<!--
  This source file is part of the Swift.org open source project

  Copyright (c) 2021 Apple Inc. and the Swift project authors
  Licensed under Apache License v2.0 with Runtime Library Exception

  See https://swift.org/LICENSE.txt for license information
  See https://swift.org/CONTRIBUTORS.txt for Swift project authors
-->

<script>
// This component renders token text as a link to a given type.
import Reference from 'docc-render/components/ContentNode/Reference.vue';
import referencesProvider from 'docc-render/mixins/referencesProvider';

export default {
  name: 'LinkableToken',
  mixins: [referencesProvider],
  render(createElement) {
    if (this.preciseIdentifier && this.preciseIdentifier.includes('KingKit')) {
      return createElement('a', {
        attrs: {
          href: this.genPreciseIdentifier(this.preciseIdentifier),
        },
      }, (
        this.$slots.default
      ));
    }
    const reference = this.references[this.identifier];
    // internal and external link
    if (reference && reference.url) {
      return createElement(Reference, {
        props: {
          url: reference.url,
          kind: reference.kind,
          role: reference.role,
        },
      }, (
        this.$slots.default
      ));
    }
    // unresolved link, use span tag
    return createElement('span', {}, (
      this.$slots.default
    ));
  },
  props: {
    identifier: {
      type: String,
      required: true,
      default: () => '',
    },
    preciseIdentifier: {
      type: String,
      required: false,
      default: () => '',
    },
  },
  methods: {
    genPreciseIdentifier(identifier) {
      const result = {
        namespace: null,
        module: null,
        symbolName: null,
        symbolType: null,
      };
      let index = 0;
      // 解析命名空间前缀
      const prefix = identifier.slice(0, 2); // 获取前两个字符
      switch (prefix) {
      case 's:':
        result.namespace = 'Swift';
        break;
      case 'v:':
        result.namespace = 'Variable';
        break;
      case 'f:':
        result.namespace = 'Function';
        break;
      case 'e:':
        result.namespace = 'EnumValue';
        break;
      default:
        throw new Error(`Unsupported precise identifier prefix: ${prefix}`);
      }
      index += 2; // 跳过前缀解析
      // 动态解析模块长度和内容
      let moduleLength = '';
      while (/\d/.test(identifier[index])) {
        moduleLength += identifier[index]; // 动态累积数字字符
        index += 1;
      }
      moduleLength = parseInt(moduleLength, 10); // 转换为整数长度
      result.module = identifier.slice(index, index + moduleLength); // 提取模块名称
      index += moduleLength;
      // 动态解析符号名称的长度与内容
      let symbolLength = '';
      while (/\d/.test(identifier[index])) {
        symbolLength += identifier[index]; // 动态累积数字字符
        index += 1;
      }
      symbolLength = parseInt(symbolLength, 10); // 转换为整数长度
      result.symbolName = identifier.slice(index, index + symbolLength); // 提取符号名称
      index += symbolLength;
      // 解析符号类型
      const symbolTypeCode = identifier[index]; // 最后一个字符表示符号类型
      switch (symbolTypeCode) {
      case 'V':
        result.symbolType = 'Struct';
        break;
      case 'C':
        result.symbolType = 'Class';
        break;
      case 'F':
        result.symbolType = 'Function';
        break;
      case 'E':
        result.symbolType = 'Enum';
        break;
      case 'P':
        result.symbolType = 'Protocol';
        break;
      default:
        result.symbolType = 'Unknown';
      }

      const moduleName = result.module.toLowerCase();
      return `/${moduleName}/documentation/${moduleName}/${result.symbolName}/`;
    },
  },
};
</script>

<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/n/nv9qcacyl.css';
import '../../css/t/tgrq921at.css';
import '../../css/w/wuij3bc9t.css';
import '../../css/l/lkt5jbcct.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":640,"height":480};
const content = `<g class="nv9qcacyl"><path class="tgrq921at"/><path class="wuij3bc9t"/><path class="lkt5jbcct"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="flag:be-4x3" /></template>

<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/z/zr9vd4-ii.css';
import '../../css/d/dpujpmb3k.css';
import '../../css/n/nub4pkb3h.css';
import '../../css/p/p1wnyz0zl.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="zr9vd4-ii"><path class="dpujpmb3k"/><path class="nub4pkb3h"/></g><path class="p1wnyz0zl"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="pikaicons:refresh-contrast" /></template>

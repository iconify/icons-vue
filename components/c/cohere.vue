<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/x/xj89fg-ll.css';
import '../../css/a/aiktpkdyu.css';
import '../../css/e/e5pewabxf.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":128,"height":128};
const content = `<path class="xj89fg-ll"/><path class="aiktpkdyu"/><path class="e5pewabxf"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="devicon:cohere" /></template>

<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/d/dg5_obbze.css';
import '../../css/g/g4afxdb8k.css';
import '../../css/l/lzfe2tbtn.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":128,"height":128};
const content = `<path class="dg5_obbze"/><path class="g4afxdb8k"/><path class="lzfe2tbtn"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="devicon:obsstudio" /></template>

<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/c/cuyn6tgcc.css';
import '../../css/n/ni5y33lsp.css';
import '../../css/a/a7-xnbbew.css';
import '../../css/l/l7gfy4baa.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="cuyn6tgcc"><path class="ni5y33lsp"/><path class="a7-xnbbew"/><path class="l7gfy4baa"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="fmicon:wallet-outline" /></template>

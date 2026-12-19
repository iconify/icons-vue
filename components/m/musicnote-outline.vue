<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/c/cuyn6tgcc.css';
import '../../css/p/p-qrwnbnd.css';
import '../../css/v/v-zs6ki2v.css';
import '../../css/j/jcbt3c1kb.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="cuyn6tgcc"><path class="p-qrwnbnd"/><path class="v-zs6ki2v"/><path class="jcbt3c1kb"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="fmicon:musicnote-outline" /></template>

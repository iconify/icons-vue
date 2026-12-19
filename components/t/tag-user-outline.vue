<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/c/cuyn6tgcc.css';
import '../../css/g/gj4oghbtd.css';
import '../../css/g/gj4hxzb4m.css';
import '../../css/r/raw-n8clw.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="cuyn6tgcc"><path class="gj4oghbtd"/><path class="gj4hxzb4m"/><path class="raw-n8clw"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="fmicon:tag-user-outline" /></template>

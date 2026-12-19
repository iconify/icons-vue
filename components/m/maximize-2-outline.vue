<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/c/cuyn6tgcc.css';
import '../../css/m/mrobf1bfk.css';
import '../../css/b/b8igczdra.css';
import '../../css/u/uu5k5sn8z.css';
import '../../css/o/os6cqybed.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="cuyn6tgcc"><path class="mrobf1bfk"/><path class="b8igczdra"/><path class="uu5k5sn8z"/><path class="os6cqybed"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="fmicon:maximize-2-outline" /></template>

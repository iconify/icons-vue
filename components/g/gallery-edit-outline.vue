<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/c/cuyn6tgcc.css';
import '../../css/e/ezndfvp5n.css';
import '../../css/m/mbo573e-e.css';
import '../../css/m/mtl6hrb6w.css';
import '../../css/s/skajzhb0a.css';
import '../../css/p/pgf0ggekd.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="cuyn6tgcc"><path class="ezndfvp5n"/><path class="mbo573e-e"/><path class="mtl6hrb6w"/><path class="skajzhb0a"/><path class="pgf0ggekd"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="fmicon:gallery-edit-outline" /></template>

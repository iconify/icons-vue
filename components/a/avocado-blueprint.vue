<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/s/s9nmekbvz.css';
import '../../css/m/m8xnbnbxy.css';
import '../../css/p/pjierpbhn.css';
import '../../css/r/rbzq4bjzv.css';
import '../../css/c/cg-bu_nay.css';
import '../../css/b/b1ei72ied.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="s9nmekbvz"><path class="m8xnbnbxy wm-deco"/><path class="pjierpbhn wm-deco"/><path class="rbzq4bjzv wm-deco"/><path class="cg-bu_nay wm-k"/><path class="b1ei72ied wm-a"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="withicons:avocado-blueprint" /></template>

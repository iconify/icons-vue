<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/s/s9nmekbvz.css';
import '../../css/l/lj2qkgfps.css';
import '../../css/h/hlyqy5b0e.css';
import '../../css/v/vs6a_abkg.css';
import '../../css/i/iff3kgz5n.css';
import '../../css/v/vg-j3jb8d.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="s9nmekbvz"><path class="lj2qkgfps wm-deco"/><path class="hlyqy5b0e wm-deco"/><path class="vs6a_abkg wm-deco"/><path class="iff3kgz5n wm-k"/><path class="vg-j3jb8d wm-a"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="withicons:caravan-blueprint" /></template>

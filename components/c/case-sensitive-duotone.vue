<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/d/dt0cm9dhy.css';
import '../../css/b/bp40q4rof.css';
import '../../css/j/j1a2c8bwj.css';
import '../../css/c/ca9u49blc.css';
import '../../css/d/dhjxaem7f.css';
import '../../css/c/cwm6-jb5h.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="dt0cm9dhy"><rect class="bp40q4rof"/><path class="j1a2c8bwj"/><path class="ca9u49blc"/><path class="dhjxaem7f"/><path class="cwm6-jb5h"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:case-sensitive-duotone" /></template>

<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/d/dt0cm9dhy.css';
import '../../css/l/lnyhkdmbk.css';
import '../../css/k/k_cx7sb0x.css';
import '../../css/l/lz5bzhbjy.css';
import '../../css/i/izou83f4e.css';
import '../../css/o/ojhb_wbkl.css';
import '../../css/r/rrgabdbqh.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="dt0cm9dhy"><path class="lnyhkdmbk"/><path class="k_cx7sb0x"/><path class="lz5bzhbjy"/><path class="izou83f4e"/><path class="ojhb_wbkl"/><path class="rrgabdbqh"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:folder-key-filled" /></template>

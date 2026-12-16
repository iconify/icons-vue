<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/s/s9nmekbvz.css';
import '../../css/r/runeecbxb.css';
import '../../css/j/jl091ybta.css';
import '../../css/j/jh6evf9xk.css';
import '../../css/k/kka7g1suo.css';
import '../../css/g/gn36r-bzt.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="s9nmekbvz"><path class="runeecbxb wm-deco"/><path class="jl091ybta wm-deco"/><path class="jh6evf9xk wm-k"/><circle class="kka7g1suo wm-k"/><path class="gn36r-bzt wm-a"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="withicons:iron-blueprint" /></template>

<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/t/tczw_hbsg.css';
import '../../css/p/p56gsb2wk.css';
import '../../css/j/jlgjk7b-p.css';
import '../../css/j/jj8vk5bcu.css';
import '../../css/j/jzwz8cc5p.css';
import '../../css/h/h1v9vhoqj.css';
import '../../css/v/vshypvzbt.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="tczw_hbsg"><path class="p56gsb2wk wm-k"/><path class="jlgjk7b-p wm-a"/><path class="jj8vk5bcu wm-shadow"/><path class="jzwz8cc5p wm-k"/><path class="h1v9vhoqj wm-a"/><circle class="vshypvzbt wm-k"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="withicons:fishing-rod-engrave" /></template>

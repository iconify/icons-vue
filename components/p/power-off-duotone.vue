<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/d/dt0cm9dhy.css';
import '../../css/m/m_jwnwxld.css';
import '../../css/u/uedh6w4ln.css';
import '../../css/u/us1j5xbdh.css';
import '../../css/r/rc20j6byk.css';
import '../../css/s/sxs-rfblv.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="dt0cm9dhy"><path class="m_jwnwxld"/><path class="uedh6w4ln"/><path class="us1j5xbdh"/><path class="rc20j6byk"/><path class="sxs-rfblv"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:power-off-duotone" /></template>

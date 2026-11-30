<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/d/dt0cm9dhy.css';
import '../../css/g/g_wxucd1k.css';
import '../../css/r/rxp3dn14x.css';
import '../../css/o/odgjt5bkq.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="dt0cm9dhy"><path class="g_wxucd1k"/><path class="rxp3dn14x"/><path class="odgjt5bkq"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:download-tray" /></template>

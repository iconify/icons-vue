<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/q/qq5l1tbzd.css';
import '../../css/d/dt0cm9dhy.css';
import '../../css/g/geqqdr26k.css';
import '../../css/o/o73w3-f6f.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="qq5l1tbzd secondary"/><g class="dt0cm9dhy primary"><path class="geqqdr26k"/><path class="o73w3-f6f"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="iconaut:mysql-duo" /></template>

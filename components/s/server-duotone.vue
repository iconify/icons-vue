<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/d/dt0cm9dhy.css';
import '../../css/s/s_75_kkpj.css';
import '../../css/a/asi6h5wiw.css';
import '../../css/m/m8uq34bbl.css';
import '../../css/g/g55iymi6z.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="dt0cm9dhy"><path class="s_75_kkpj"/><path class="asi6h5wiw"/><path class="s_75_kkpj"/><path class="asi6h5wiw"/><path class="m8uq34bbl"/><path class="g55iymi6z"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:server-duotone" /></template>

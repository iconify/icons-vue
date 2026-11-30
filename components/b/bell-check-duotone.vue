<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/d/dt0cm9dhy.css';
import '../../css/g/gzo6ztwko.css';
import '../../css/c/cya2h9bxi.css';
import '../../css/i/iuesphc6c.css';
import '../../css/y/y75e_vb7z.css';
import '../../css/c/cv51etbuj.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="dt0cm9dhy"><path class="gzo6ztwko"/><path class="cya2h9bxi"/><path class="iuesphc6c"/><path class="y75e_vb7z"/><path class="cv51etbuj"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:bell-check-duotone" /></template>

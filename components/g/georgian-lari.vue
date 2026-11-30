<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/d/dt0cm9dhy.css';
import '../../css/f/fcd7cdbqe.css';
import '../../css/d/du1ca8xbl.css';
import '../../css/l/lio6fyirw.css';
import '../../css/u/ui32hib9b.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="dt0cm9dhy"><path class="fcd7cdbqe"/><path class="du1ca8xbl"/><path class="lio6fyirw"/><path class="ui32hib9b"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:georgian-lari" /></template>

<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/o/o9w8r7b2h.css';
import '../../css/k/kexaihbvp.css';
import '../../css/p/pkubwxh_r.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><rect class="o9w8r7b2h"/><line x1="12" x2="12" y1="14.5" y2="8.5"/><circle class="kexaihbvp"/><path class="pkubwxh_r"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:repeater" /></template>

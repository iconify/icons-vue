<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/s/sen4-jebu.css';
import '../../css/o/o9bigiq7j.css';
import '../../css/l/lktg0g8-h.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><rect class="sen4-jebu"/><path class="o9bigiq7j"/><line x1="7.5" x2="10" y1="17.75" y2="17.75"/><path class="lktg0g8-h"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:mobile-payment" /></template>

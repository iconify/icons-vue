<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/d/ddbnb8bla.css';
import '../../css/y/yukx6eb0d.css';
import '../../css/f/fqg-d6bob.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="ddbnb8bla"/><circle class="yukx6eb0d"/><path class="fqg-d6bob"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:location-pin-minus" /></template>

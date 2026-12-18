<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hciktv99c.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="hciktv99c"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:manta-ray" /></template>

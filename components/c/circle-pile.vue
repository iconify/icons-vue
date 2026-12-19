<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/m/mzo7ptp4t.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="mzo7ptp4t"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:circle-pile" /></template>

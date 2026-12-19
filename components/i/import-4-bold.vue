<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/c/cfj-hlnpq.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="cfj-hlnpq"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="fmicon:import-4-bold" /></template>

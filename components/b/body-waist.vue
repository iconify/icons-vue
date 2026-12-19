<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/a/ase5lhtpc.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="ase5lhtpc"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:body-waist" /></template>

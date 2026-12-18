<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/y/y9l_3ib7d.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="y9l_3ib7d"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:bell-pause" /></template>

<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/o/ontfqbcjm.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="ontfqbcjm"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:plug-connect-vert" /></template>

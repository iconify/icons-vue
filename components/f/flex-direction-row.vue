<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/q/q-3o10bix.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="q-3o10bix"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:flex-direction-row" /></template>

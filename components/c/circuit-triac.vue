<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/i/iql9a4bjk.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="iql9a4bjk"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="tabler:circuit-triac" /></template>

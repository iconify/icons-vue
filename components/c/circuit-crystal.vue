<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/u/uj6hweb2m.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="uj6hweb2m"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="tabler:circuit-crystal" /></template>

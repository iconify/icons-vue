<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/s/sexry91pz.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="sexry91pz"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="tabler:ruler-2-filled" /></template>

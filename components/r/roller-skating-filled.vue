<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/y/yrpd6pbeq.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="yrpd6pbeq"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="tabler:roller-skating-filled" /></template>

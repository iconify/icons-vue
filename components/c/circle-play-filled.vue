<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/f/fqobx_fed.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="fqobx_fed"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="tabler:circle-play-filled" /></template>

<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/n/n88u7iw6r.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="n88u7iw6r"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="tabler:hexagonal-pyramid-filled" /></template>

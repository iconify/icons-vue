<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/u/ul3qidcer.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="ul3qidcer"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="tabler:hourglass-high-filled" /></template>

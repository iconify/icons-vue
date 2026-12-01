<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/f/f7a5d7bdo.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="f7a5d7bdo"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="tabler:rosette-number-7-filled" /></template>

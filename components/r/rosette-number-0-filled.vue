<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/m/mu3fiw4im.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="mu3fiw4im"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="tabler:rosette-number-0-filled" /></template>

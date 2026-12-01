<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/v/vft395-3a.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="vft395-3a"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="tabler:pentagon-number-9-filled" /></template>

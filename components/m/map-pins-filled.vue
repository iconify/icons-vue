<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/l/lu4mts8da.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="lu4mts8da"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="tabler:map-pins-filled" /></template>

<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/b/b298zszdu.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="b298zszdu"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="tabler:photo-pentagon-filled" /></template>

<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/x/ximao8b9k.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="ximao8b9k"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="tabler:square-percentage-filled" /></template>

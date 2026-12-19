<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/e/ekbyiwbgg.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="ekbyiwbgg"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:circle-person-simple" /></template>

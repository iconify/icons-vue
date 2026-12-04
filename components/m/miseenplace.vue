<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/i/id46lvhmz.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="id46lvhmz"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="thesvg:miseenplace" /></template>

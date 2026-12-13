<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/k/k1dlgja4g.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="k1dlgja4g"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="iconaut:behance-solid" /></template>

<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/v/vtpy43e_g.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="vtpy43e_g"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="iconaut:line-start-circle-solid" /></template>

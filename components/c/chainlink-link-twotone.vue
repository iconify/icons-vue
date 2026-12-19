<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/o/oxh9haczp.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="oxh9haczp"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="fmicon:chainlink-link-twotone" /></template>

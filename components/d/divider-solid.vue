<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/h6agq-b-g.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="h6agq-b-g"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:divider-solid" /></template>

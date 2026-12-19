<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/h_z4jnvto.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="h_z4jnvto"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:square-chevron-left-right" /></template>

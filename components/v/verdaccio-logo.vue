<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/m/mnb0d3ibc.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="mnb0d3ibc"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:verdaccio-logo" /></template>

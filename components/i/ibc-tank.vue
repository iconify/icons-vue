<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/d/d5saqx_4t.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="d5saqx_4t"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="cbi:ibc-tank" /></template>

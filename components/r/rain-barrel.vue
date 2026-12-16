<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/a/ao4t0vygv.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="ao4t0vygv"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="cbi:rain-barrel" /></template>

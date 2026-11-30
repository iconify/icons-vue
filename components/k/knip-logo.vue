<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/p/pynnjt47a.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="pynnjt47a"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:knip-logo" /></template>

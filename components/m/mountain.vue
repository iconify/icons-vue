<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/s/slm57-63t.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="slm57-63t"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:mountain" /></template>

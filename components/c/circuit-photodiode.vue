<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/e/ebm3wbv1a.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="ebm3wbv1a"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="tabler:circuit-photodiode" /></template>

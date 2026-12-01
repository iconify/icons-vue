<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/i/il4wgkbir.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="il4wgkbir"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="tabler:noise-reduction-filled" /></template>

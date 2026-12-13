<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/i/ih6e3ih3i.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="ih6e3ih3i"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="tabler:uranus" /></template>

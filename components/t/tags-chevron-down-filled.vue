<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/e/e6l3crbwf.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="e6l3crbwf"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="tabler:tags-chevron-down-filled" /></template>

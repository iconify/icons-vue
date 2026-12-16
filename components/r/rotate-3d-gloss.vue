<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/s/s-2kckq8t.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="s-2kckq8t"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="withicons:rotate-3d-gloss" /></template>

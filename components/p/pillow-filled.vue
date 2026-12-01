<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/t/tvb6fvqac.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="tvb6fvqac"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="tabler:pillow-filled" /></template>

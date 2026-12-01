<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/p/pzn6nsb5z.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="pzn6nsb5z"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="tabler:perspective-filled" /></template>

<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/d/dezf3czzd.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="dezf3czzd"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="tabler:user-spark" /></template>

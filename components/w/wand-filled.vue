<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/t/tksvju_ic.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="tksvju_ic"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="tabler:wand-filled" /></template>

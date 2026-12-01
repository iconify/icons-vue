<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/s/s6p97c28b.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="s6p97c28b"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="tabler:scuba-diving" /></template>

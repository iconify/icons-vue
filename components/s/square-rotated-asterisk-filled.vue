<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/y/yta9ht71z.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="yta9ht71z"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="tabler:square-rotated-asterisk-filled" /></template>

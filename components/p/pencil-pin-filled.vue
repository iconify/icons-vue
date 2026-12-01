<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/f/flz7bqb7b.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="flz7bqb7b"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="tabler:pencil-pin-filled" /></template>

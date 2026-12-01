<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/c/cfu3eimvj.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="cfu3eimvj"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="tabler:gender-agender-filled" /></template>

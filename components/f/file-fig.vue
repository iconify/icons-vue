<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/t/tf0txyn6a.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="tf0txyn6a"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:file-fig" /></template>

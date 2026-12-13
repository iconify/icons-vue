<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/b/bo99n8b9a.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="bo99n8b9a"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="iconaut:postgresql-solid" /></template>

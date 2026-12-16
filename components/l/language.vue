<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/f/f__n_fh8c.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="f__n_fh8c"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="meteor-icons:language" /></template>

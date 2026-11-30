<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/h5g96ykor.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="h5g96ykor"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:dialogflow-logo" /></template>

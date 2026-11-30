<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/z/zjle5qwvy.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="zjle5qwvy"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="iconaut:student-solid" /></template>

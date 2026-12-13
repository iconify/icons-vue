<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/v/v2o5j-bob.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="v2o5j-bob"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="meteor-icons:file-up" /></template>

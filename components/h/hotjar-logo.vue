<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/v/vsqv0jopo.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="vsqv0jopo"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:hotjar-logo" /></template>

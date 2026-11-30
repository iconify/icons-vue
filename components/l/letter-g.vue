<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/a/aefz9n9ow.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="aefz9n9ow"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:letter-g" /></template>

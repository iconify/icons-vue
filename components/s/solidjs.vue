<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hexe8vcyk.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="hexe8vcyk"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="meteor-icons:solidjs" /></template>

<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/f/fb812-szy.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="fb812-szy"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:format-clear" /></template>

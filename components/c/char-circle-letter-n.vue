<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/b/b4kfbnbxg.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="b4kfbnbxg"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:char-circle-letter-n" /></template>

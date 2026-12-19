<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/a/abk9z7bsx.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="abk9z7bsx"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:char-circle-letter-w" /></template>

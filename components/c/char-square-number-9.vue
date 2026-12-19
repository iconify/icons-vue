<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/i/il6xqfqki.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="il6xqfqki"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:char-square-number-9" /></template>

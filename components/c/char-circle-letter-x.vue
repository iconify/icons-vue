<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/p/p5lnd0vvy.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="p5lnd0vvy"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:char-circle-letter-x" /></template>

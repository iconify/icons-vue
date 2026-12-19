<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/g/g23jr4bum.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="g23jr4bum"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:char-circle-number-1" /></template>

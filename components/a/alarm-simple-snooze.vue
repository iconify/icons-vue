<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/c/c-k7j36ex.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="c-k7j36ex"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:alarm-simple-snooze" /></template>

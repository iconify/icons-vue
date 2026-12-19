<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/a/ac0l16bag.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="ac0l16bag"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:moon-snooze" /></template>

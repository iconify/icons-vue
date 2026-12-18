<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/l/l255uzbqg.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="l255uzbqg"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="biskit:message-bubble" /></template>

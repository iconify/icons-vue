<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/q/qza3e9mby.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="qza3e9mby"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="cbi:gardena-4700-2-inox" /></template>

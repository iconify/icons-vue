<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/d/du9hc2bgt.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="du9hc2bgt"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:localxpose-logo" /></template>

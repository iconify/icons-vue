<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/o/osap0fvny.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="osap0fvny"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="vadivam:question-mark" /></template>

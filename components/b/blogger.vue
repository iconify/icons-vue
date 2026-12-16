<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/f/fzn58fb1i.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="fzn58fb1i"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="meteor-icons:blogger" /></template>

<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/c/co9wvm0rr.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="co9wvm0rr"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:codeceptjs-logo" /></template>

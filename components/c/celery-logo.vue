<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/a/at5fl9yxc.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="at5fl9yxc"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:celery-logo" /></template>

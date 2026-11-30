<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/r/rc3lver0e.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="rc3lver0e"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:codemagic-logo" /></template>

<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/g/g95atbbgc.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="g95atbbgc"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:chatwoot-logo-filled" /></template>

<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/b/bbcm-4bbs.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="bbcm-4bbs"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="tabler:message-reply-filled" /></template>

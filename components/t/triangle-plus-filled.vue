<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/b/b0knlxhbe.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="b0knlxhbe"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="tabler:triangle-plus-filled" /></template>

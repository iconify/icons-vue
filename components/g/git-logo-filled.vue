<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/z/zix80_7tt.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="zix80_7tt"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:git-logo-filled" /></template>

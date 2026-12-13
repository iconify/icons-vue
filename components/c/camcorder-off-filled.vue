<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/h52xdv6wx.css';
import '../../css/y/ykvuddmeu.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path clip-rule="evenodd" class="h52xdv6wx"/><path class="ykvuddmeu"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="lucide-extended:camcorder-off-filled" /></template>

<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/n/npkk5food.css';
import '../../css/x/xufou-bbi.css';
import '../../css/m/mhocilbxr.css';
import '../../css/g/gybd_cucs.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="npkk5food wm-k"/><path class="wm-k xufou-bbi"/><path class="mhocilbxr wm-k"/><path class="gybd_cucs wm-s"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="withicons-bauhaus:keyboard-off" /></template>

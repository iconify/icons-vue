<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/a/agza9qevi.css';
import '../../css/v/v43gysxys.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path clip-rule="evenodd" class="agza9qevi"/><path class="v43gysxys"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="lucide-extended:clipboard-copy-filled" /></template>

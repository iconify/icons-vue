<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/b/b7d9o98st.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path clip-rule="evenodd" class="b7d9o98st"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="lucide-extended:salad-filled" /></template>

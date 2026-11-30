<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/s/suoe8yq9n.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path transform="translate(6)" class="suoe8yq9n"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kubai-line:speaker" /></template>

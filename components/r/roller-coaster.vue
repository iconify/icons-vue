<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/k/kl3j5fbcb.css';
import '../../css/n/nf33xwhmd.css';
import '../../css/i/iohfsny-u.css';
import '../../css/j/jm5diqjmt.css';
import '../../css/l/lhso2xb9l.css';
import '../../css/k/kpqjsfbux.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="kl3j5fbcb wm-shadow"/><path class="nf33xwhmd wm-k"/><path class="iohfsny-u wm-k"/><path class="jm5diqjmt wm-k"/><path class="lhso2xb9l wm-s"/><path class="kpqjsfbux wm-s"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="withicons-pastel:roller-coaster" /></template>
